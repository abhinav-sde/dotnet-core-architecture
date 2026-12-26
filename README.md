# .NET Core & C# Architecture

Welcome to the .NET Architecture repository. This guide explains the architecture styles implemented in this lab, from layered monoliths to microservices, serverless, and BFF.

## Table of Contents

### 1. Architecture Basics
- 1.1 [What is software architecture?](#11-what-is-software-architecture)
- 1.2 [How do you choose an architecture?](#12-how-do-you-choose-an-architecture)

### 2. Layered & Clean Styles
- 2.1 [Layered / N-Tier](#21-layered--n-tier)
- 2.2 [Clean Architecture](#22-clean-architecture)
- 2.3 [Onion Architecture](#23-onion-architecture)
- 2.4 [Hexagonal Architecture](#24-hexagonal-architecture)

### 3. Application Patterns
- 3.1 [CQRS](#31-cqrs)
- 3.2 [Vertical Slice](#32-vertical-slice)
- 3.3 [Domain-Driven Design](#33-domain-driven-design)
- 3.4 [Modular Monolith](#34-modular-monolith)

### 4. Distributed Styles
- 4.1 [Microservices](#41-microservices)
- 4.2 [Plugin Architecture](#42-plugin-architecture)
- 4.3 [Event-Driven Architecture](#43-event-driven-architecture)
- 4.4 [Serverless](#44-serverless)
- 4.5 [API Gateway and BFF](#45-api-gateway-and-bff)

### 5. Study Tracks in This Repo
- 5.1 [Topic index](#51-topic-index)

---

## 1. Architecture Basics

### 1.1 What is software architecture?
- The high-level structure of a system: modules, boundaries, dependencies, and communication.
- Good architecture makes change, testing, and scaling cheaper.

### 1.2 How do you choose an architecture?
- Start from team size, domain complexity, deployment needs, and consistency requirements.
- Prefer the simplest style that protects the important boundaries.

[Back to Top](#table-of-contents)

---

## 2. Layered & Clean Styles

### 2.1 Layered / N-Tier
- Presentation, business, and data access layers.
- Dependencies point downward. Simple and familiar, but the domain can leak into UI or database details.
- See [1. Layered Architecture (N-Tier)](./1.%20Layered%20Architecture%20%28N-Tier%29/README.md).

### 2.2 Clean Architecture
- Domain at the center. Application use cases around it. Infrastructure and UI on the outside.
- Dependency rule: source code dependencies point inward.
- See [2. Clean Architecture](./2.%20Clean%20Architecture%20%28Uncle%20Bob%29/README.md).

### 2.3 Onion Architecture
- Similar inward dependencies, with domain model and domain services at the core.
- See [3. Onion Architecture](./3.%20Onion%20Architecture/README.md).

### 2.4 Hexagonal Architecture
- Application core talks to the outside through ports. Adapters implement those ports for HTTP, SQL, queues, and tests.
- See [4. Hexagonal Architecture](./4.%20Hexagonal%20Architecture%20%28Ports%20%26%20Adapters%29/README.md).

[Back to Top](#table-of-contents)

---

## 3. Application Patterns

### 3.1 CQRS
- Separate write commands from read queries.
- Useful when read and write models, scale, or storage differ.
- See [5. CQRS](./5.%20CQRS%20%28Command%20Query%20Responsibility%20Segregation%29/README.md).

### 3.2 Vertical Slice
- Organize by feature, not by technical layer.
- Each slice owns its request, handler, validation, and data access.
- See [6. Vertical Slice Architecture](./6.%20Vertical%20Slice%20Architecture/README.md).

### 3.3 Domain-Driven Design
- Model the business with ubiquitous language, bounded contexts, entities, value objects, and aggregates.
- See [7. Domain-Driven Design](./7.%20Domain-Driven%20Design%20%28DDD%29/README.md).

### 3.4 Modular Monolith
- One deployable unit with strong module boundaries.
- A practical step before microservices.
- See [8. Modular Monolith Architecture](./8.%20Modular%20Monolith%20Architecture/README.md).

[Back to Top](#table-of-contents)

---

## 4. Distributed Styles

### 4.1 Microservices
- Independently deployable services, each with its own data.
- Need API gateway, messaging, observability, and disciplined contracts.
- See [9. Microservices Architecture](./9.%20Microservices%20Architecture/README.md).

### 4.2 Plugin Architecture
- Core host loads extensions through a stable contract.
- Useful for products that grow by optional features.
- See [10. Plugin Architecture](./10.%20Plugin%20Architecture/README.md).

### 4.3 Event-Driven Architecture
- Services react to events instead of only synchronous calls.
- Improves decoupling and needs idempotent consumers.
- See [11. Event-Driven Architecture](./11.%20Event-Driven%20Architecture%20%28EDA%29/README.md).

### 4.4 Serverless
- Functions and managed services scale per event.
- Watch cold starts, execution limits, and local testing.
- See [12. Serverless Architecture](./12.%20Serverless%20Architecture%20%28Azure%20Functions%29/README.md).

### 4.5 API Gateway and BFF
- Gateway is the shared front door.
- BFF tailors an API to one client, such as web or mobile.
- See [13. API Gateway + BFF](./13.%20API%20Gateway%20%2B%20BFF%20%28Backend%20for%20Frontend%29/README.md).

[Back to Top](#table-of-contents)

---

## 5. Study Tracks in This Repo

### 5.1 Topic index
- All architecture folders listed above.
- [Interview questions](./interview-questions.md)

[Back to Top](#table-of-contents)

---

Personal Project by Abhinav Jha
