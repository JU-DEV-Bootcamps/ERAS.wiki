# What is Monolithic architecture
Monolithic architecture is a software design paradigm in which an application is built as _a single unified unit_. In this architectural style, all components of the application—such as the user interface, business logic, and data access layers—are tightly coupled and run as a single process. An associated meaning of the core word “monolith” relates to the fact that its substance is _all of one piece_, making its composition completely uniform.
![Example of Monolithic architecture](https://media.geeksforgeeks.org/wp-content/uploads/20240405152350/Monolithic-Architecture.webp)

This approach contrasts with distributed architectures, such as microservices, where the application is divided into smaller, independent services.

## Key Characteristics
1. Unified Codebase: All the components of the application share a single codebase and are deployed together.
2. Tightly Coupled Components: Each part of the system is interconnected, making the application function as a cohesive whole.
3. Single Deployment Unit: The entire application is packaged and deployed as a single executable or file.
4. Centralized Data Storage: Typically relies on a single database to manage and store data.
5. Vertical Scaling: Scaling is achieved by increasing the resources (e.g., CPU, memory) of the server hosting the application.

## Advantages and Challenges of Monolithic Architecture
Starting with the advantages:
1. Simplicity: Development and deployment processes are straightforward since all components are part of a single application.
2. Ease of Testing: Testing is simplified as the entire application can be tested as a single unit.

However, the challenges associated are:
1. Scalability Constraints: Scaling can be limited by the server’s hardware capabilities.
2. Limited Flexibility: It’s challenging to adopt new technologies or modify individual components without impacting the entire system.
3. Deployment Risks: A change in one part of the system may require redeploying the entire application, increasing the risk of introducing new bugs.

# Comparison with alternatives
Microservices architecture is an alternative to monolithic architecture, where the application is divided into smaller, independent services that communicate over a network. Each service typically handles a specific business function and can be developed, deployed, and scaled independently.
![Example of Microservices architecture](https://media.licdn.com/dms/image/D4D12AQHaSn4BKOG0IA/article-cover_image-shrink_600_2000/0/1721087758339?e=2147483647&v=beta&t=4FDSp6eW-DfblISQ_-PY0caZltIma_mVzZTA7yr8NLs)

## Key Characteristics of Microservices Architecture
1. Decoupled Components: Each service operates independently, with its own codebase and database.
2. Independent Deployment: Services can be updated and deployed independently without affecting the entire system.
3. Horizontal Scaling: Scaling can be achieved by adding more instances of specific services.
4. Technology Diversity: Teams can use different technologies for different services based on their requirements.

## Key Differences between Monolith and Microservices
* Creation: A monolithic system _is easier to build_ than one based in microservices architecture, thanks to it having a more basic overall design. Microservices architecture requires the use of a design that’s considerably more involved to plan and construct.
* Debugging: Debugging works better in a more straightforward context, which is exactly what monolithic architectures offer.
* Time to market: Time to market is metric that measures how quickly goods can be manufactured and put into distribution channels. Monolithic applications only use one codebase, which frees developers from having to incorporate software from multiple services.

# How to select the best architecture - ERAS
Some questions to consider selecting the architecture:
* How Important Are Performance and Scalability?
* Where Will the Software Live?
* How Rapidly Will the Application Evolve?
* What Is the Skill Level of Your Development Team?

# How to scale Monolithic architecture
Designing a monolithic architecture with future scalability in mind requires adopting patterns and principles that allow for modularity, maintainability, and a smooth transition to distributed systems if needed. Below are the key solutions for implementing a monolith architecture while considering future migration to microservices or event-driven architectures.

* **Modular Monolith**: A modular monolith is a monolithic application divided into independent, well-defined modules that interact with each other through clear interfaces. Its key principles are: High Cohesion (Group related functionalities within a single module), Low Coupling (Minimize dependencies between modules). It facilitates extraction of individual modules into microservices in the future.
* **Layered Monolith**: A layered monolith organizes the application into layers, each with a distinct responsibility, such as presentation, business logic, and data access. Its key principles are: Strict separation of concerns across layers and each layer interacts only with the layer directly below or above it.
* **Domain-Oriented Monolith**: This approach uses principles from Domain-Driven Design (DDD) to organize the monolith into bounded contexts, each representing a distinct domain of the business. Its key principles are: Define clear boundaries for each domain, use domain models to encapsulate business rules and ensure that bounded contexts interact through well-defined APIs or domain events.

## Common architecture styles used
When designing a monolithic system that is modular and scalable, architecture styles play a critical role in defining the internal structure. These styles provide guidelines for organizing the codebase and dependencies, ensuring the system is maintainable and adaptable for future growth.

### Hexagonal Architecture (Ports and Adapters)
Pattern: Modular Monoliths or Domain-Oriented Monoliths. 
Hexagonal Architecture organizes the application into a core logic surrounded by interfaces for communication with the outside world. These interfaces are categorized as "ports" (input/output operations) and "adapters" (implementations of these ports).

Its key principles are:
* The core domain logic is independent of external frameworks, databases, or user interfaces.
* Ports define the input and output boundaries, while adapters implement these boundaries (e.g., database connectors, API interfaces).
And its benefits are:
* Facilitates replacement or addition of adapters (e.g., switching databases).
* Modular design makes it easier to extract parts of the monolith into microservices.

![Hexagonal Architecture](https://miro.medium.com/v2/resize:fit:1170/1*aD3zDFzcF5Y2_27dvU213Q.png)

### Onion Architecture
Pattern: Domain-Oriented Monoliths. Onion Architecture organizes the system in concentric layers, with the domain model at the core. Each layer depends on the one closer to the core but is unaware of outer layers. 

Its key principles are:
* The innermost layer contains domain entities and business logic.
* Outer layers include application services, infrastructure, and UI, interacting with the core through interfaces.

![Onion Architecture](https://dz2cdn1.dzone.com/storage/temp/4436217-kolka.png)

### Clean Architecture
Pattern: Modular Monoliths and Layered Monoliths. Clean Architecture emphasizes separating use cases, domain logic, and external systems through well-defined layers. It extends the principles of Onion Architecture by focusing on the independence of each layer.

Its key principles are:
* Entities (business models) form the innermost layer, followed by use cases (application-specific rules).
* External systems (e.g., UI, database) form the outermost layer, interacting with inner layers through interfaces.
* Dependency rules ensure nothing in an inner layer depends on something in an outer layer.

![Clean Architecture](https://cdn-media-1.freecodecamp.org/images/YsN6twE3-4Q4OYpgxoModmx29I8zthQ3f0OR)

# Resources
[Article: Monolithic Architecture](https://www.ibm.com/think/topics/monolithic-architecture)

[Video: Choosing the correct architecture](https://youtu.be/a8YpqVbtf6A?si=S_wfDPA5cxhGLi8B)

[Article: Architecture Key Considerations](https://www.codesee.io/learning-center/application-architecture#key-considerations)

[Video: Monolith to Microservices](https://youtu.be/Ef_bf8sHj7E?si=Qef7ltXBzj6qCVAJ)

[Docs: Common Architectures with ASP.NET](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures#clean-architecture)